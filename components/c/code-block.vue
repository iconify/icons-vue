<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o6uy7_zzx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o6uy7_zzx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:code-block" /></template>
