<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dh4z7nb8c.css';
import '../../css/e/e-7lpbyxe.css';
import '../../css/s/se65hcc8f.css';
import '../../css/g/gdu1arb4p.css';
import '../../css/v/v-x4mjbow.css';
import '../../css/v/v2bbyubqv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><circle class="dh4z7nb8c wm-k"/><circle class="e-7lpbyxe wm-k"/><path class="se65hcc8f wm-k"/><rect class="gdu1arb4p wm-k"/><path class="v-x4mjbow wm-k"/><path class="v2bbyubqv wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:motorcycle" /></template>
