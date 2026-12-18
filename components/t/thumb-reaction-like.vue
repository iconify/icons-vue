<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kkq9xx7co.css';
import '../../css/f/fqfgo3bve.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kkq9xx7co"/><path class="fqfgo3bve"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:thumb-reaction-like" /></template>
