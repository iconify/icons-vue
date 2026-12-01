<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b4d2mnltm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b4d2mnltm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mood-silence-filled" /></template>
