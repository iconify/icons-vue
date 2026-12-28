<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c7zzwwb9u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c7zzwwb9u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:calendar-x-2" /></template>
