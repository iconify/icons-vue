<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l-mvzirfp.css';
import '../../css/a/ag8m3b2ki.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l-mvzirfp"/><path class="ag8m3b2ki"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:arrow-left-duo-solid" /></template>
