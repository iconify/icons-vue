<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f031jxjlr.css';
import '../../css/y/y-7f4vbdd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f031jxjlr"/><path class="y-7f4vbdd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:home-simple-contrast" /></template>
