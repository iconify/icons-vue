<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nix5ezvtm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nix5ezvtm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:goblet" /></template>
