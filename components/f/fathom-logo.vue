<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bodkr6bsr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bodkr6bsr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:fathom-logo" /></template>
