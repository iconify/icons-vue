<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bjcs9kucq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bjcs9kucq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:google-tag-manager-logo-filled" /></template>
