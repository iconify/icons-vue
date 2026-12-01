<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/my8b55yhs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="my8b55yhs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:peace-filled" /></template>
