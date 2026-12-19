<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/db0wm_p_q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="db0wm_p_q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:justify-content-space-evenly" /></template>
