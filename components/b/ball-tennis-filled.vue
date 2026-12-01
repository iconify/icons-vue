<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/voex1m4qs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="voex1m4qs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:ball-tennis-filled" /></template>
