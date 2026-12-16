<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/exwrc0-ch.css';
import '../../css/m/m_a18sbus.css';
import '../../css/b/bnlhw8pzs.css';
import '../../css/e/er3xk56ah.css';
import '../../css/s/sg34o9b3y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="exwrc0-ch"><path class="m_a18sbus wm-shadow"/><path class="bnlhw8pzs wm-shadow"/><path class="er3xk56ah wm-shadow"/><path class="sg34o9b3y wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:circle" /></template>
