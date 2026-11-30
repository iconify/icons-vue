<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e6uynqbrw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e6uynqbrw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:material-design-icons-logo-filled" /></template>
