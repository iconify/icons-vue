<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v-_dd2ofy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v-_dd2ofy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:wagmi-logo-filled" /></template>
