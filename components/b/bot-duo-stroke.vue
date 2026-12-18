<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ni5_h2gqf.css';
import '../../css/t/te-aabcko.css';
import '../../css/s/sdzixob3b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ni5_h2gqf"/><path class="te-aabcko"/><path class="sdzixob3b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:bot-duo-stroke" /></template>
