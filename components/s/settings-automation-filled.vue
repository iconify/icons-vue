<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/htulo56ro.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="htulo56ro"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:settings-automation-filled" /></template>
