<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/ly5-os_2r.css';
import '../../css/j/jess_dncc.css';
import '../../css/s/skad7fb9c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ly5-os_2r"/><path class="jess_dncc"/><path class="skad7fb9c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:forward-item-twotone" /></template>
