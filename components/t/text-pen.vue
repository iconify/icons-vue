<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dg3tmhb6d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dg3tmhb6d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:text-pen" /></template>
