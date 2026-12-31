<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wuqz_sblw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wuqz_sblw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:users-ai" /></template>
