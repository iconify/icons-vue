<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t2qqsqluj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t2qqsqluj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mood-sad-2-filled" /></template>
