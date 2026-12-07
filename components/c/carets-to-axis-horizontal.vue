<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bsy4q_7jk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bsy4q_7jk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:carets-to-axis-horizontal" /></template>
