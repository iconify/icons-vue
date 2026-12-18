<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lu03ppbuo.css';
import '../../css/j/jhajdy5bb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lu03ppbuo"/><path class="jhajdy5bb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:twitter-duo-solid" /></template>
