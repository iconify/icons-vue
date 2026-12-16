<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ogbk7dbjy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ogbk7dbjy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:message-square-heart-gloss" /></template>
