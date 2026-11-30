<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uksmgacvn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uksmgacvn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:chai-logo" /></template>
