<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x8mmebswj.css';
import '../../css/f/f00cqtphf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x8mmebswj"/><path class="f00cqtphf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:home-simple-duo-solid" /></template>
