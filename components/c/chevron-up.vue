<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/okau6yj1o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="okau6yj1o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:chevron-up" /></template>
