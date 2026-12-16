<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n1lsf0bnc.css';
import '../../css/h/hvei0tbij.css';
import '../../css/c/ca41k3b-d.css';
import '../../css/s/sw2ss7brp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="n1lsf0bnc"><path class="hvei0tbij"/><path class="ca41k3b-d wm-a"/><path class="sw2ss7brp wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:monitor-check-solid" /></template>
