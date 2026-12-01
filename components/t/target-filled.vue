<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mf0lccchu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mf0lccchu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:target-filled" /></template>
