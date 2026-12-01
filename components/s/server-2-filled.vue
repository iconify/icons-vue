<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nu-vq3-sp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nu-vq3-sp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:server-2-filled" /></template>
