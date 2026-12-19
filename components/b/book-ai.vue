<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lq6s75boi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lq6s75boi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:book-ai" /></template>
