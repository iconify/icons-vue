<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/otj4wr99s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="otj4wr99s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:tags-chevron-right-filled" /></template>
