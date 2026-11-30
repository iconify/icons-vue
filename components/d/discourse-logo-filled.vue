<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nmv8uw20x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nmv8uw20x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:discourse-logo-filled" /></template>
