<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ariphebct.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ariphebct"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:moon-last-quarter" /></template>
