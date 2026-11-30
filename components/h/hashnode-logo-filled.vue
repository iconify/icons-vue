<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v7xbub36e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v7xbub36e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hashnode-logo-filled" /></template>
