<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f-592qbie.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f-592qbie"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rabbitmq-logo-filled" /></template>
