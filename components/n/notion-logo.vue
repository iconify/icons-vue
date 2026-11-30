<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f7xvzcd7i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f7xvzcd7i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:notion-logo" /></template>
