<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nzome4blm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nzome4blm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:message-forward-filled" /></template>
