<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tgepjmjlt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tgepjmjlt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:creative-commons-filled" /></template>
