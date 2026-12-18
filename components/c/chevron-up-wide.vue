<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/za-k6jbae.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="za-k6jbae"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:chevron-up-wide" /></template>
