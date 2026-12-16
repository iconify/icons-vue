<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n1lsf0bnc.css';
import '../../css/p/pszotxrzc.css';
import '../../css/o/ork2vi3sr.css';
import '../../css/m/mr60onbll.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="n1lsf0bnc"><path class="pszotxrzc"/><path class="ork2vi3sr wm-a"/><path class="mr60onbll wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:toggle-right-solid" /></template>
