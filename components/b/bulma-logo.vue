<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vei9eofyv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vei9eofyv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bulma-logo" /></template>
