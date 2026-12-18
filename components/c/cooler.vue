<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qtu1syx7m.css';
import '../../css/q/qcg4y-b6f.css';
import '../../css/s/s6ury3bui.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="qtu1syx7m"/><path class="qcg4y-b6f"/><rect class="s6ury3bui"/><line x1="12" x2="12" y1="18" y2="14.5"/><line x1="13.52" x2="10.48" y1="17.13" y2="15.38"/><line x1="10.48" x2="13.52" y1="17.13" y2="15.38"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cooler" /></template>
