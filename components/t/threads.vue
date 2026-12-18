<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/li_kcubsq.css';
import '../../css/j/joho3bdiv.css';
import '../../css/p/pwc846ben.css';
import '../../css/f/frj8n_8kd.css';
import '../../css/f/frxp-e1qd.css';
import '../../css/b/bajixkbxa.css';
import '../../css/j/js3ycpb_t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="li_kcubsq"/><path class="joho3bdiv"/><path class="pwc846ben"/><path class="frj8n_8kd"/><path class="frxp-e1qd"/><path class="bajixkbxa"/><path class="js3ycpb_t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:threads" /></template>
