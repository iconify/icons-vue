<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e2xgs4bwy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e2xgs4bwy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:tags-chevron-up-filled" /></template>
