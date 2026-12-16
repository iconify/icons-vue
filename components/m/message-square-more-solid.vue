<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a6k7lj_2k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a6k7lj_2k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:message-square-more-solid" /></template>
