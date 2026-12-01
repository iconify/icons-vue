<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m3qh3i6jv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m3qh3i6jv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:wash-dry-f-filled" /></template>
