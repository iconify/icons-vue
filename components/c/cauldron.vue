<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s-srr_bap.css';
import '../../css/k/kjaq6w4et.css';
import '../../css/g/gnr__7b4k.css';
import '../../css/v/v_gnnn-1f.css';
import '../../css/h/hw75gbejg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s-srr_bap wm-k"/><path class="kjaq6w4et wm-k"/><path class="gnr__7b4k wm-k"/><path class="v_gnnn-1f wm-k"/><path class="hw75gbejg wm-s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:cauldron" /></template>
