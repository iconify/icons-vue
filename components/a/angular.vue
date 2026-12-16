<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o93xzr5ot.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o93xzr5ot"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:angular" /></template>
