<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f65z9gbnd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f65z9gbnd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:ground" /></template>
