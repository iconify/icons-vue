<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/atmencbbw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="atmencbbw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:junit5-logo-filled" /></template>
