<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t08xybcim.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t08xybcim"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:redash-logo" /></template>
