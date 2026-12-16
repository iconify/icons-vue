<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z59iibo5d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z59iibo5d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:play-story-solid" /></template>
