<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f7vzd6xkl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f7vzd6xkl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-trending-up" /></template>
