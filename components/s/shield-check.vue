<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m_75ist6h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m_75ist6h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shield-check" /></template>
