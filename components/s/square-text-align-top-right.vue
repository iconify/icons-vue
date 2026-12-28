<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gu5f5v_ls.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gu5f5v_ls"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:square-text-align-top-right" /></template>
