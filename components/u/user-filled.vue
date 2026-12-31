<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/en6_0acwu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="en6_0acwu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:user-filled" /></template>
