<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/blen9bc2r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="blen9bc2r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:book-2-filled" /></template>
