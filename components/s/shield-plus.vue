<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nkcc36pvv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nkcc36pvv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:shield-plus" /></template>
