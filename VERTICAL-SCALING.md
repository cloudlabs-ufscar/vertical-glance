# Escalonamento vertical de vCPU: metadefs do Glance (fork CloudLabs)

Este repositório (branch `dev`, base `stable/2026.2`) recebeu só **dados**:
duas definições de metadados (*metadefs*) para as propriedades do
escalonamento vertical de vCPU implementado no Nova (ver
`VERTICAL-SCALING.md` do repositório nova). Nenhum código do Glance mudou.

| Commit | Conteúdo |
|---|---|
| `c3d93bc7b` | `etc/metadefs/compute-vertical-scaling.json` e `etc/metadefs/compute-vertical-scaling-placement.json` |

## O que mudou, como e por quê

**Por quê.** O Horizon edita extra specs de flavor e propriedades de imagem
pela ação *Update Metadata*, que lê os metadefs do Glance. Com os namespaces
novos, o administrador escolhe `hw:vcpus_max` / `hw:vcpus_placement` numa lista,
com título, descrição e tipo, em vez de digitar a chave à mão. É o "caminho
rápido sem código" da seção 9.1 do `PATCH-GUIDE.md`.

**Como.** Dois arquivos JSON no diretório de metadefs:

| Namespace | Recursos | Propriedade gerada | Tipo |
|---|---|---|---|
| `OS::Compute::VerticalScaling` | `OS::Nova::Flavor` (prefixo `hw:`) | `hw:vcpus_max` | inteiro ≥ 1 |
| | `OS::Glance::Image` (prefixo `hw_`) | `hw_vcpus_max` | inteiro ≥ 1 |
| | `OS::Cinder::Volume` (prefixo `hw_`, alvo `image`) | `hw_vcpus_max` | inteiro ≥ 1 |
| `OS::Compute::VerticalScalingPlacement` | `OS::Nova::Flavor` (prefixo `hw:`) | `hw:vcpus_placement` | `current` ou `max` |

A estratégia de Placement ficou num namespace separado porque só faz sentido
em flavors: um namespace com prefixo vale para todos os tipos de recurso
associados, e `hw_vcpus_placement` numa imagem não teria efeito.

Significado das propriedades (aplicadas pelo Nova, não pelo Glance):

- `hw:vcpus_max`: teto de vCPUs ao vivo; deve ser maior que o `vcpus` do flavor
  (o mínimo, usado no boot).
- `hw_vcpus_max` (imagem/volume): só **reduz** o teto do flavor.
- `hw:vcpus_placement`: `current` aloca no Placement as vCPUs atuais (densidade,
  subir pode falhar com 409); `max` aloca o teto o tempo todo.

## Comandos

O deploy automático (`os-deploy`) só atualiza o código e reinicia o serviço;
os metadefs ficam no banco e precisam ser carregados uma vez:

```sh
# DevStack (usuário stack)
/opt/stack/data/venv/bin/glance-manage --config-file /etc/glance/glance-api.conf \
    db_load_metadefs /opt/stack/glance/etc/metadefs
```

Namespaces que já existem são ignorados. Para atualizar um namespace já
carregado, use `--merge` (e `--prefer_new` para sobrescrever propriedades).

Conferir:

```sh
openstack image metadef namespace list | grep -i vertical
openstack image metadef namespace show OS::Compute::VerticalScaling
openstack image metadef property list OS::Compute::VerticalScaling
```

No Horizon: *Admin → Compute → Flavors → Update Metadata* (ou *Images →
Update Metadata*) mostra o grupo **Vertical scaling (live vCPUs)**.

## Situação no c2

Carregados no DevStack do c2 em 2026-12-18 (os dois namespaces aparecem na
listagem).
