<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mp_oadc8w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mp_oadc8w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-text-to-image" /></template>
