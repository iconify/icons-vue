<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/i/irn7ygbpj.css';
import '../../css/s/s_vbpw2hu.css';
import '../../css/v/vj1cnoy-m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="irn7ygbpj wm-shadow"/><path class="s_vbpw2hu wm-shadow"/><path class="vj1cnoy-m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:drafting-compass" /></template>
