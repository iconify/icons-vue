<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x1hm_uy2r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x1hm_uy2r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-question" /></template>
