<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zo7lulbku.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zo7lulbku"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:yolo-logo-filled" /></template>
