<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l5ahyvbzw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l5ahyvbzw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:users" /></template>
