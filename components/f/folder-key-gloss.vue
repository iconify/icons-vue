<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tm5emrb5z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tm5emrb5z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-key-gloss" /></template>
