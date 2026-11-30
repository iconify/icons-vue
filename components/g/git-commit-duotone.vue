<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/l/l7tz4wtzp.css';
import '../../css/n/nfc7eccyv.css';
import '../../css/v/v8rtp7bie.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="l7tz4wtzp"/><path class="nfc7eccyv"/><path class="v8rtp7bie"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:git-commit-duotone" /></template>
