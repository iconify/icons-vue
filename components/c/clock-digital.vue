<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gy28wzbkg.css';
import '../../css/i/ieirl6b0o.css';
import '../../css/h/hx0l-b09t.css';
import '../../css/q/qs2cyybdr.css';
import '../../css/e/ed4fy9bll.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="gy28wzbkg"/><rect class="ieirl6b0o"/><rect class="hx0l-b09t"/><circle class="qs2cyybdr"/><circle class="ed4fy9bll"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:clock-digital" /></template>
