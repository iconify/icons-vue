<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iek-6lbrt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iek-6lbrt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:scroll" /></template>
