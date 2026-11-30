<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jh8q0-0kt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jh8q0-0kt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:volume-speaker" /></template>
