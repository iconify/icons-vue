<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dvdy91b9l.css';
import '../../css/z/zj6qj7blx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dvdy91b9l"/><path class="zj6qj7blx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:log-in-right-duo-solid" /></template>
