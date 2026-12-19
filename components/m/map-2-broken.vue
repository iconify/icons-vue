<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cbmbppteh.css';
import '../../css/e/egxw8nbcn.css';
import '../../css/b/bhcnj9bmi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cbmbppteh"/><path class="egxw8nbcn"/><path class="bhcnj9bmi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:map-2-broken" /></template>
