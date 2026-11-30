<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zsky56bhq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zsky56bhq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cloud-native-build-logo-filled" /></template>
