<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/adl2enbjm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="adl2enbjm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:map-route-filled" /></template>
