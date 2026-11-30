<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gkn0q9-af.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gkn0q9-af"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:letter-c" /></template>
