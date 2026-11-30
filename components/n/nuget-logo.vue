<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jt14sgbnf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jt14sgbnf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:nuget-logo" /></template>
