<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j5_-5yorf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j5_-5yorf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:user-question" /></template>
