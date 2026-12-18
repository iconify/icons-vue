<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eyo272b6n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eyo272b6n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:key-left" /></template>
