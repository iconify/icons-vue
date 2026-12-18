<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e8i4k9jjt.css';
import '../../css/i/iujhwzeon.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e8i4k9jjt"/><path class="iujhwzeon"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chat-duo-stroke" /></template>
