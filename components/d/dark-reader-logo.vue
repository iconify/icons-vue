<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nkgx9grvr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nkgx9grvr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:dark-reader-logo" /></template>
