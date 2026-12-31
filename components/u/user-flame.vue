<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bppb-j4hs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bppb-j4hs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:user-flame" /></template>
