<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mxt7h-bas.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mxt7h-bas"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dashed-dots-triangle" /></template>
