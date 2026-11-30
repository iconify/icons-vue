<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z3hrvul-s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z3hrvul-s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:line-start-triangle-solid" /></template>
