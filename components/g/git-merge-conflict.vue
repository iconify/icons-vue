<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c47vth0oy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c47vth0oy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:git-merge-conflict" /></template>
