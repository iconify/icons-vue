<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ni6ko-bep.css';
import '../../css/n/n98wclb3b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ni6ko-bep"/><path class="n98wclb3b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:fire-duo-stroke" /></template>
