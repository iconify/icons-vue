<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/atro18bgo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="atro18bgo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:asana-logo-filled" /></template>
