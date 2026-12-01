<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j990aubaw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j990aubaw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:square-rotated-forbid-filled" /></template>
