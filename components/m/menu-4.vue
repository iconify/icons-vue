<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vxqu4bb7c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vxqu4bb7c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:menu-4" /></template>
