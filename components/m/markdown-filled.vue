<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b462fbb4t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b462fbb4t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:markdown-filled" /></template>
