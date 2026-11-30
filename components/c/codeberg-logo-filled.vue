<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ay5vqpbda.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ay5vqpbda"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:codeberg-logo-filled" /></template>
