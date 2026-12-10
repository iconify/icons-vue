<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7flanb5s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j7flanb5s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:brand-anthropic" /></template>
