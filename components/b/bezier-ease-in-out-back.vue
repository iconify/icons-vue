<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n1qaaccah.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n1qaaccah"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bezier-ease-in-out-back" /></template>
