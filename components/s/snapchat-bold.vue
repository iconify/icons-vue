<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ib1igmbhk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ib1igmbhk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:snapchat-bold" /></template>
