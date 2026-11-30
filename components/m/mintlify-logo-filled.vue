<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s4jr19b6q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s4jr19b6q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mintlify-logo-filled" /></template>
