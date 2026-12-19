<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q7u_dpbzx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q7u_dpbzx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:book-open-3" /></template>
