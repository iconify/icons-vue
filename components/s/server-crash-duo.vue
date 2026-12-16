<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/m5hvigbmi.css';
import '../../css/r/rdb4pqcid.css';
import '../../css/c/cgi6aebyp.css';
import '../../css/j/jes-ovvpz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="m5hvigbmi"/><path class="rdb4pqcid wm-s"/><path class="cgi6aebyp"/><path class="jes-ovvpz wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:server-crash-duo" /></template>
