<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n2f3htb5x.css';
import '../../css/e/enp-co3rd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n2f3htb5x"/><path class="enp-co3rd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:discord-contrast" /></template>
