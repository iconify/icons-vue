<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p36-y2bei.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p36-y2bei"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:id-badge-filled" /></template>
