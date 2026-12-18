<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/s4ss3eb7h.css';
import '../../css/f/fk3lkiblh.css';
import '../../css/u/udjc14p8n.css';
import '../../css/d/ddamj9byl.css';
import '../../css/q/qdztn-ftg.css';
import '../../css/o/ownpes0zt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="5" x2="5" y1="3.5" y2="20.5"/><line x1="19" x2="19" y1="3.5" y2="20.5"/><line x1="5" x2="19" y1="6.5" y2="16"/><line x1="5" x2="19" y1="12" y2="6"/><line x1="5" x2="19" y1="17.5" y2="19.5"/><circle class="s4ss3eb7h"/><circle class="fk3lkiblh"/><circle class="udjc14p8n"/><circle class="ddamj9byl"/><circle class="qdztn-ftg"/><circle class="ownpes0zt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-slope" /></template>
