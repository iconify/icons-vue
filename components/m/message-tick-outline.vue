<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/dg5pu0b3j.css';
import '../../css/w/w7aa2j4zb.css';
import '../../css/h/h8k1orxad.css';
import '../../css/l/ljtrztbdy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="dg5pu0b3j"/><path class="w7aa2j4zb"/><path class="h8k1orxad"/><path class="ljtrztbdy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-tick-outline" /></template>
