<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h2rn45bur.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h2rn45bur"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:layout-collage-filled" /></template>
