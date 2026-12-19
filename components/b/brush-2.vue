<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c5a0bmbau.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c5a0bmbau"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:brush-2" /></template>
