<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hcef16ban.css';
import '../../css/v/vnkw86bka.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hcef16ban"/><path class="vnkw86bka"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:keyboard-wireless-contrast" /></template>
