<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gyq8lmbcc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gyq8lmbcc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:ball-american-football-filled" /></template>
